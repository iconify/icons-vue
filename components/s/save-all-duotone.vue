<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/ms_pyhbht.css';
import '../../css/y/yhtsec-5q.css';
import '../../css/g/gcj3mbb0a.css';
import '../../css/t/t3w8yqyck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ms_pyhbht"/><path class="yhtsec-5q"/><path class="gcj3mbb0a"/><path class="t3w8yqyck"/><path class="ms_pyhbht"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:save-all-duotone" /></template>
