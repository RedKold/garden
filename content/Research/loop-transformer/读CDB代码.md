```python
	def forward_prelude(self, input_ids: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor | None]:
	       injection = self.embed_tokens.forward(input_ids)
	       injection = injection * self._embed_scale
	       for layer_id, layer in enumerate(self.prelude.op_list):
	           injection = layer.forward(
	               injection, cache_layer_id=self.prelude_cache_layer_index(layer_id)
	           )
	       if self._state_init != "zero" and self._state_init_std > 0:
	           state = torch.empty_like(injection)
	           std = self._state_init_std
	           torch.nn.init.trunc_normal_(state, std=std, a=-3 * std, b=3 * std)
	           state.mul_(self._embed_scale)
	       else:
	           state = torch.zeros_like(injection)
	       return state, injection

   def core_step(
       self,
       hidden_states: torch.Tensor,
       loop_step: int | torch.Tensor,
       injection: torch.Tensor | None,
   ) -> torch.Tensor:
       assert injection is not None
       x = self.adapter.forward(torch.cat([hidden_states, injection], dim=-1))
       for layer_id, layer in enumerate(self.layers.op_list):
           x = layer.forward(
               x,
               cache_layer_id=self.core_cache_layer_index(layer_id, loop_step),
               core_metadata_depth=(
                   loop_step if layer_id == 0 and self.loop_cache_policy == "last_exited" else None
               ),
           )
       return x
```

