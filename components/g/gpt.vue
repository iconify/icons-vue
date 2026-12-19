<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ae7hbobcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ae7hbobcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gpt" /></template>
