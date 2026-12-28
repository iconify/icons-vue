<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/idr_0ac0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="idr_0ac0i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:trowel" /></template>
