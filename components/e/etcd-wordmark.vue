<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/brm5htk_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="brm5htk_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:etcd-wordmark" /></template>
