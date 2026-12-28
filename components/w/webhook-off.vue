<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehou5-v9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ehou5-v9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:webhook-off" /></template>
