<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xlyf8bbbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xlyf8bbbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:card-holder" /></template>
