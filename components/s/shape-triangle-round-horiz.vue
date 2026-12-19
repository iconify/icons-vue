<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjo-o5brq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jjo-o5brq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-triangle-round-horiz" /></template>
