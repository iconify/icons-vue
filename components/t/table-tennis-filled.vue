<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sidg4ub5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="sidg4ub5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:table-tennis-filled" /></template>
