<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k9iwe6blw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k9iwe6blw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-left" /></template>
