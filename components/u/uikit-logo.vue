<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rb32xuzoj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rb32xuzoj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:uikit-logo" /></template>
