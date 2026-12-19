<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v_g-u-b1a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v_g-u-b1a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:archive-plus" /></template>
