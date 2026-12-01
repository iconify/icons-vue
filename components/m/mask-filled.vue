<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a4wwax2_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a4wwax2_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mask-filled" /></template>
