<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s5_wc605i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s5_wc605i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:badge" /></template>
