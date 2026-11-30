<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/prq21sifz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="prq21sifz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zerotier-logo-filled" /></template>
