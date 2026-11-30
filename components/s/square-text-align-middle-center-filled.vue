<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hb_2xbbks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hb_2xbbks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-middle-center-filled" /></template>
