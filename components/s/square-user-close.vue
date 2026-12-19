<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eur1a4jvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eur1a4jvt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-user-close" /></template>
