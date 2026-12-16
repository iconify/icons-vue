<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xsrg4f38b.css';
import '../../css/x/xiprupbly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="xsrg4f38b"/><circle class="xiprupbly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:pqcheck" /></template>
