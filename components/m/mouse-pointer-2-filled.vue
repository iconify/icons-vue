<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pev-_ybop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pev-_ybop"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mouse-pointer-2-filled" /></template>
