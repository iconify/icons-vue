<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cvaatabap.css';
import '../../css/c/cth1h7-2w.css';
import '../../css/j/j4pp1rb1m.css';
import '../../css/o/oyco6li0i.css';
import '../../css/k/kqb-babyq.css';
import '../../css/c/cs86-3t-j.css';
import '../../css/f/f53x4oauy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cvaatabap"/><path class="cth1h7-2w"/><path class="j4pp1rb1m"/><path class="oyco6li0i"/><path class="kqb-babyq"/><path class="cs86-3t-j"/><path class="f53x4oauy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bulb-on-solid" /></template>
