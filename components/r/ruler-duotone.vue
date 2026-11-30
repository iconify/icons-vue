<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vv-9tjurc.css';
import '../../css/b/bgf5kmbmm.css';
import '../../css/p/p_dzlwb1b.css';
import '../../css/a/a2vz9wcor.css';
import '../../css/t/t3502gnas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vv-9tjurc"/><path class="vv-9tjurc"/><path class="bgf5kmbmm"/><path class="p_dzlwb1b"/><path class="a2vz9wcor"/><path class="t3502gnas"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ruler-duotone" /></template>
