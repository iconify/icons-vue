<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a_zh5b6rb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a_zh5b6rb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:delivery-24h" /></template>
