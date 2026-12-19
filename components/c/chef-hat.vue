<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ypi2gpr0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ypi2gpr0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chef-hat" /></template>
