<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwz6b_-ck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwz6b_-ck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:avatar-woman-2" /></template>
