<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asv53_xel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asv53_xel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-sing-filled" /></template>
