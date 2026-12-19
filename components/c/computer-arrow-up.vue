<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/euellgbrg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="euellgbrg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-arrow-up" /></template>
