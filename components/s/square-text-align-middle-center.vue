<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bcilrgbco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bcilrgbco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-text-align-middle-center" /></template>
