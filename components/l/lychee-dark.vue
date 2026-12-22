<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wz0ex3bhz.css';
import '../../css/c/c6enc_bst.css';
import '../../css/b/bdvho4_ne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="wz0ex3bhz"/><path class="c6enc_bst"/><path class="bdvho4_ne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:lychee-dark" /></template>
