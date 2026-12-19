<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u9b95gb_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u9b95gb_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-error-2-l" /></template>
