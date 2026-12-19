<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jslqh83cs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jslqh83cs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-omega" /></template>
