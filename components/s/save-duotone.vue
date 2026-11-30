<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m_zjykfeh.css';
import '../../css/a/arrlnhb0r.css';
import '../../css/k/kng8cebte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m_zjykfeh"/><path class="m_zjykfeh"/><path class="arrlnhb0r"/><path class="kng8cebte"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:save-duotone" /></template>
