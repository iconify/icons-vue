<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qc35yjb8h.css';
import '../../css/e/e2yiksi1e.css';
import '../../css/c/cj3msbc3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qc35yjb8h wm-k"/><path class="e2yiksi1e wm-k"/><path class="cj3msbc3h wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:ladybug" /></template>
