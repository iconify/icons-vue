<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cq30twtoz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cq30twtoz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:free-rights-filled" /></template>
