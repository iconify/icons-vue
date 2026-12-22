<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/exe34v-jr.css';
import '../../css/d/djb5aqbdv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="exe34v-jr"/><path class="djb5aqbdv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:package-question-mark-filled" /></template>
