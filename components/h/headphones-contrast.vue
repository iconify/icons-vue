<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/p/pq2nr7sve.css';
import '../../css/q/q8bpkdb1z.css';
import '../../css/z/zwzmvub8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="pq2nr7sve"/><path class="q8bpkdb1z"/></g><path class="zwzmvub8u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:headphones-contrast" /></template>
