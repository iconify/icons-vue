<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ftwy3abqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ftwy3abqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:post-training" /></template>
