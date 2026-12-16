<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lsboibj7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lsboibj7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:boxing-glove-solid" /></template>
