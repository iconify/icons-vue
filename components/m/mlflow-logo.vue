<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fo8ss5bui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fo8ss5bui"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mlflow-logo" /></template>
