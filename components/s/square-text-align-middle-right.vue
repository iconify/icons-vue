<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vi0_pfbvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vi0_pfbvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-text-align-middle-right" /></template>
