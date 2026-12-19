<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dyq9m06hi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dyq9m06hi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-ai" /></template>
