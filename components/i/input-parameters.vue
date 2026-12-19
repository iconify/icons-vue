<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzcneh69s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uzcneh69s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:input-parameters" /></template>
