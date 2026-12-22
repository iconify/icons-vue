<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/exiyjccmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="exiyjccmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:user-question-mark-filled" /></template>
