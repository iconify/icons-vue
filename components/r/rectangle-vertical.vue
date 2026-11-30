<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ylan_abie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ylan_abie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:rectangle-vertical" /></template>
