<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v88wbgb7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v88wbgb7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-dot-corner" /></template>
