<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-mja-bse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="l-mja-bse"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:shield-question-mark-filled" /></template>
