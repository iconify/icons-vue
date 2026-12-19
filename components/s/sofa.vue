<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jedqn80nn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jedqn80nn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sofa" /></template>
