<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_omj5b5w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_omj5b5w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-ai" /></template>
