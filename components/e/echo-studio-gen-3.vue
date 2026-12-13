<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tk0l8f9-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tk0l8f9-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:echo-studio-gen-3" /></template>
