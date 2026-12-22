<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lhcq-xb3l.css';
import '../../css/e/eyg7d7b1m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lhcq-xb3l"/><path class="eyg7d7b1m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:bug-x-filled" /></template>
