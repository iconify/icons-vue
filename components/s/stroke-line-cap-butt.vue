<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pn_yk6b2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pn_yk6b2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:stroke-line-cap-butt" /></template>
