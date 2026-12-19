<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iznzvcbem.css';
import '../../css/o/o6t0kpbfn.css';
import '../../css/a/ar6ifvlte.css';
import '../../css/s/s30ep7boz.css';
import '../../css/z/zlwqqkrze.css';
import '../../css/l/lnpjmqpbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iznzvcbem"/><path class="o6t0kpbfn"/><path class="ar6ifvlte"/><path class="s30ep7boz"/><path class="zlwqqkrze"/><path class="lnpjmqpbo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:box-add-broken" /></template>
