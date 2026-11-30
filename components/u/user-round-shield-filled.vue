<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yzoi8eb1o.css';
import '../../css/f/f64o1xb1m.css';
import '../../css/u/uqwnyhbyu.css';
import '../../css/n/nowrnsble.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yzoi8eb1o"/><path class="f64o1xb1m"/><path class="uqwnyhbyu"/><path class="nowrnsble"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-shield-filled" /></template>
