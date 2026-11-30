<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kskb5ibvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kskb5ibvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rstudio-ide-logo" /></template>
