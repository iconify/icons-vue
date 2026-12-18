<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxr3l6btr.css';
import '../../css/q/qxnx1pbuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxr3l6btr"/><path class="qxnx1pbuj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:moon-contrast" /></template>
