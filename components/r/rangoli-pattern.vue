<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/shu3xdl9q.css';
import '../../css/e/eecknhb8h.css';
import '../../css/c/cg9dk0bbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><circle class="shu3xdl9q"/><path class="eecknhb8h"/><circle class="cg9dk0bbx wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rangoli-pattern" /></template>
