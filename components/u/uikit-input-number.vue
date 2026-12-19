<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nbu5uzbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nbu5uzbdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-input-number" /></template>
