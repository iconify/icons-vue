<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gmv06yb2h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gmv06yb2h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-up-right" /></template>
