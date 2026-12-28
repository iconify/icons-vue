<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ghlm3zbvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ghlm3zbvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:badge-off" /></template>
