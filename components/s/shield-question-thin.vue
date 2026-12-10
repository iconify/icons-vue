<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h5t_uvb7h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="h5t_uvb7h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:shield-question-thin" /></template>
