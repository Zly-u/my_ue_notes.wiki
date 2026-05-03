# BP Bindable Delegates
```cpp
UCLASS()
class LS_API ASomePlayerState : public APlayerState
{
	GENERATED_BODY()
	
	public:
		
		DECLARE_DYNAMIC_DELEGATE_OneParam(FOnAttributesInitializedDelegate, UPlayerAttributeSet*, Attributes);
		DECLARE_MULTICAST_DELEGATE_OneParam(FOnAttributesInitializedEvent, UPlayerAttributeSet*);
		FOnAttributesInitializedEvent OnAttributesInitialized;
		UFUNCTION(BlueprintCallable)
		void BindOnAttributesInitialized(FOnAttributesInitializedDelegate Delegate);
}

void ASomePlayerState::BindOnAttributesInitialized(FOnAttributesInitializedDelegate Delegate)
{
	OnAttributesInitialized.Add(
		FOnAttributesInitializedEvent::FDelegate::CreateUFunction(Delegate.GetUObject(), Delegate.GetFunctionName())
	);
}
```
