<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kw359cc8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kw359cc8u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hasura-logo-filled" /></template>
