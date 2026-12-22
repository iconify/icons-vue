<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/s/s7sannb6v.css';
import '../../css/l/lduru1b9y.css';
import '../../css/e/eqbdsd7vq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="s7sannb6v"/><path class="lduru1b9y"/><path class="eqbdsd7vq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:text-cursor" /></template>
