#Usage
```xml

<controls:BindableStackLayout HeightRequest="48"
                                              ItemsSource="{Binding Items}"
                                              Orientation="Horizontal">
                    <controls:BindableStackLayout.ItemTemplate>
                        <DataTemplate>
                            <Grid BackgroundColor="Gray">
                                <Label Text="{Binding Index}"
                                       TextColor="White" />
                            </Grid>
                        </DataTemplate>
                    </controls:BindableStackLayout.ItemTemplate>
                </controls:BindableStackLayout>
```
#### DataTemplate must View (not Cell)