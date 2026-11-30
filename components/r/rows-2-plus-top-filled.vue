<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/te7df1bse.css';
import '../../css/z/z-0200b-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="te7df1bse"/><path class="z-0200b-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rows-2-plus-top-filled" /></template>
