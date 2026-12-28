<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nheivtu0l.css';
import '../../css/v/v_nwa2baj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nheivtu0l"/><path clip-rule="evenodd" class="v_nwa2baj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:car-plug-filled" /></template>
