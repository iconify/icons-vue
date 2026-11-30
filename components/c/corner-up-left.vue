<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/loq5gglka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="loq5gglka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-up-left" /></template>
