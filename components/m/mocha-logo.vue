<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s52lndbso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s52lndbso"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mocha-logo" /></template>
