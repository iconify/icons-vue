<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nup1b29er.css';
import '../../css/i/i2ikovb1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nup1b29er"/><path clip-rule="evenodd" class="i2ikovb1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:card-sim-filled" /></template>
