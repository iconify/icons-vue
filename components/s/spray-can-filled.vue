<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n5i5n8bfa.css';
import '../../css/i/i3plw6b9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="n5i5n8bfa"/><path class="i3plw6b9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:spray-can-filled" /></template>
