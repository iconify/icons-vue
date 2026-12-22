<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-drw6bqr.css';
import '../../css/r/rv9qkrbql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-drw6bqr"/><path class="rv9qkrbql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:vibrate-off-filled" /></template>
