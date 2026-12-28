<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jz3aueb9n.css';
import '../../css/x/x8gumnq1h.css';
import '../../css/v/vxuuswpzb.css';
import '../../css/l/l4t5o10ih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="jz3aueb9n"/><circle class="x8gumnq1h"/><circle class="vxuuswpzb"/><path class="l4t5o10ih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:tr-4x3" /></template>
