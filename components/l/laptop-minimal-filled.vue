<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tikd98e_a.css';
import '../../css/g/g5yevhbzo.css';
import '../../css/h/ho5z2rxiq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tikd98e_a"/><path class="g5yevhbzo"/><path class="ho5z2rxiq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:laptop-minimal-filled" /></template>
