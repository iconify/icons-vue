<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wpo6krbzp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wpo6krbzp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:send-filled" /></template>
