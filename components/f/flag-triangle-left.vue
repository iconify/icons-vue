<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v_55z_3zh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v_55z_3zh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:flag-triangle-left" /></template>
