<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jh4t43b5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jh4t43b5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round" /></template>
