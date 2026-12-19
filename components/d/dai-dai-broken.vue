<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mvwdxhb3l.css';
import '../../css/w/w8ao49ban.css';
import '../../css/l/lfxqtqbga.css';
import '../../css/u/uvukslrpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mvwdxhb3l"/><path class="w8ao49ban"/><path class="lfxqtqbga"/><path class="uvukslrpe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:dai-dai-broken" /></template>
