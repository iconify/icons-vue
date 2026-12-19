<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o4c7yi1iu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o4c7yi1iu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:coin-simple" /></template>
