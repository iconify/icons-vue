<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ufzywrbee.css';
import '../../css/q/qiqc24nqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ufzywrbee"/><path class="qiqc24nqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:file-text-sparkles-filled" /></template>
