<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ygug1ibsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ygug1ibsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-slash-thin" /></template>
