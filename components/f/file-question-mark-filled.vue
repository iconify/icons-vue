<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3rqcff9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="u3rqcff9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:file-question-mark-filled" /></template>
