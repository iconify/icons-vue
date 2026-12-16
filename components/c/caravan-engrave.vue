<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/z-3jkee3e.css';
import '../../css/b/b6ap4rn8h.css';
import '../../css/v/v58g2cc3j.css';
import '../../css/z/zc30igcwu.css';
import '../../css/o/orz1mjbka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="z-3jkee3e"/><path class="b6ap4rn8h wm-shadow"/><path class="v58g2cc3j"/><path class="zc30igcwu"/><path class="orz1mjbka"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:caravan-engrave" /></template>
