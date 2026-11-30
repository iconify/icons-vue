<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e99hiubds.css';
import '../../css/t/t9aaxfbgn.css';
import '../../css/n/nbib5l08z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e99hiubds"/><path class="t9aaxfbgn"/><path class="nbib5l08z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-up-line" /></template>
