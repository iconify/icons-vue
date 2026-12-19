<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/euwxft3om.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="euwxft3om"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-search" /></template>
