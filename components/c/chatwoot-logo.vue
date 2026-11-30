<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gdrym7u_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gdrym7u_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chatwoot-logo" /></template>
