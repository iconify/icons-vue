<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kqog17b2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kqog17b2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-key-filled" /></template>
