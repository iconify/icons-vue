<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v4-03ygtp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v4-03ygtp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-open" /></template>
