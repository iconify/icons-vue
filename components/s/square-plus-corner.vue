<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jbv2uwb_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jbv2uwb_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-plus-corner" /></template>
