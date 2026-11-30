<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d4bfzxekb.css';
import '../../css/l/lhn1_rb9w.css';
import '../../css/o/o1hmddckz.css';
import '../../css/u/u9f4z2bgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d4bfzxekb"/><path class="lhn1_rb9w"/><path class="o1hmddckz"/><path class="u9f4z2bgf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flame-kindling-filled" /></template>
