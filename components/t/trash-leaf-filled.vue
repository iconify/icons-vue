<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uzioc8aoo.css';
import '../../css/n/nm3oxdpps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uzioc8aoo"/><path class="nm3oxdpps"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:trash-leaf-filled" /></template>
