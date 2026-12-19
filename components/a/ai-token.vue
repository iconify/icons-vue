<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fk7qitb5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fk7qitb5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ai-token" /></template>
