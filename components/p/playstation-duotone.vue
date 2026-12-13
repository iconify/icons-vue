<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/px0xphb_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary px0xphb_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:playstation-duotone" /></template>
