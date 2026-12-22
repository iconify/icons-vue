<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lups49g3r.css';
import '../../css/z/zq9e9mbye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lups49g3r"/><path class="zq9e9mbye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mail-question-mark-filled" /></template>
