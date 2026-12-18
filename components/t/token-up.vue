<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uftmc5bup.css';
import '../../css/t/trdvn0bri.css';
import '../../css/h/hxm3anwiu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uftmc5bup"/><path class="trdvn0bri"/><path class="hxm3anwiu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:token-up" /></template>
