<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqppp2i2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="fqppp2i2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-top-right-filled" /></template>
