<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/f/fl5_0d25c.css';
import '../../css/x/x791ljixy.css';
import '../../css/x/x17ka6xqt.css';
import '../../css/z/zd-awp3in.css';
import '../../css/f/f23-nywoq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="fl5_0d25c"/><path class="x791ljixy"/><path class="x17ka6xqt"/><path class="zd-awp3in"/><path class="f23-nywoq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:decimals-arrow-right-duotone" /></template>
