<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ligkpgb6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ligkpgb6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:platformsh-logo-filled" /></template>
