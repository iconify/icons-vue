<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dj02m_xxk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dj02m_xxk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:duck-filled" /></template>
