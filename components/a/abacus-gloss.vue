<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_oenbbkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_oenbbkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:abacus-gloss" /></template>
