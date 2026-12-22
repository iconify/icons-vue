<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w19nq1btp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w19nq1btp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mouse-pointer-2-off-filled" /></template>
