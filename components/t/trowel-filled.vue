<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/toqka51bx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="toqka51bx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:trowel-filled" /></template>
