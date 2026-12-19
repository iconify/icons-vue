<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zau2xuxme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zau2xuxme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:robot-ai" /></template>
