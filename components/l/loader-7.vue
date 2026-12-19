<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vhdp23bvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vhdp23bvn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loader-7" /></template>
