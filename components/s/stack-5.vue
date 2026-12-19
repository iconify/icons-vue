<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1dih0b_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v1dih0b_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stack-5" /></template>
