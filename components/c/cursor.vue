<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8p67sbmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b8p67sbmc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:cursor" /></template>
