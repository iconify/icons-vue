<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lpk3f0btf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lpk3f0btf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-group" /></template>
